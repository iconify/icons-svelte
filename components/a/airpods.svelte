<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/ruunuobkk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ruunuobkk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:airpods" {...props}></Icon>
