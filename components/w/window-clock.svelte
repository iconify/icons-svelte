<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jmgf5hbww.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jmgf5hbww"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:window-clock" {...props}></Icon>
