<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jtsy8uj8v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jtsy8uj8v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:expand-diagonal-dot-flip" {...props}></Icon>
