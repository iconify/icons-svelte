<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hurwqt2ne.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hurwqt2ne"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:collapse-diagonal-flip" {...props}></Icon>
