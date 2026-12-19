<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kb4qqmb7d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kb4qqmb7d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:whiteboard-line-down" {...props}></Icon>
