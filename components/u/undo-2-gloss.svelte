<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f4n3fyzma.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f4n3fyzma"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:undo-2-gloss" {...props}></Icon>
