<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jzqa01b0b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jzqa01b0b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:file-terminal-gloss" {...props}></Icon>
