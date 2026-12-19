<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eiq0r4b1m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eiq0r4b1m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:border-top-left-right" {...props}></Icon>
