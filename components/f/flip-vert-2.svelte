<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ama8f69ep.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ama8f69ep"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:flip-vert-2" {...props}></Icon>
