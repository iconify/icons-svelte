<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jxrxvg4_s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jxrxvg4_s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:layers-difference-filled" {...props}></Icon>
