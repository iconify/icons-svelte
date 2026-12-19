<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qpptxkbce.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qpptxkbce"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-square-3" {...props}></Icon>
