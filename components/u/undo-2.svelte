<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nticgrbod.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nticgrbod"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:undo-2" {...props}></Icon>
