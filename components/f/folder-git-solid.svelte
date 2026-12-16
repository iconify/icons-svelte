<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x2vv51byi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x2vv51byi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:folder-git-solid" {...props}></Icon>
