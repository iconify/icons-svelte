<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sdmusl0ep.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sdmusl0ep"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-ai" {...props}></Icon>
