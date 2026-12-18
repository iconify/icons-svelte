<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cpemz3bcy.css';
import '../../css/t/t8eu_i5ja.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="cpemz3bcy"/><path class="t8eu_i5ja"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:globus" {...props}></Icon>
