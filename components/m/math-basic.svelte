<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dgdfm3b9f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dgdfm3b9f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:math-basic" {...props}></Icon>
