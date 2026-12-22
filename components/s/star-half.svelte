<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sufkdl7ep.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sufkdl7ep"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:star-half" {...props}></Icon>
