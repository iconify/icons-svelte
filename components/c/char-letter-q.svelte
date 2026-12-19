<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ehl5thank.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ehl5thank"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-letter-q" {...props}></Icon>
