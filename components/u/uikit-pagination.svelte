<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d4j7xxqsf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d4j7xxqsf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:uikit-pagination" {...props}></Icon>
