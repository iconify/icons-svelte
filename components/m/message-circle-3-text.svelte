<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/obwieacro.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="obwieacro"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-circle-3-text" {...props}></Icon>
