<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nxr1921gx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="nxr1921gx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:opennutrition-light" {...props}></Icon>
