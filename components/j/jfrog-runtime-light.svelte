<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m8sc5rj2s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="m8sc5rj2s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:jfrog-runtime-light" {...props}></Icon>
