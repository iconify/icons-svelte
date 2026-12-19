<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/ra8h26iiw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ra8h26iiw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-square-letter-t" {...props}></Icon>
