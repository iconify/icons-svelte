<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pw5x5hbij.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pw5x5hbij"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:diamond-minus" {...props}></Icon>
