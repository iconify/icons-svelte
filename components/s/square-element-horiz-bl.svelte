<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o54zdk8ie.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o54zdk8ie"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-element-horiz-bl" {...props}></Icon>
