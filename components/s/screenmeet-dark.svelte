<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tjzqsdgnt.css';
import '../../css/q/qhh0m9swj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="tjzqsdgnt"/><path class="qhh0m9swj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:screenmeet-dark" {...props}></Icon>
