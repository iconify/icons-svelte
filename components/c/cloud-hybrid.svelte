<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aiwv3f04i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aiwv3f04i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:cloud-hybrid" {...props}></Icon>
