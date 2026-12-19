<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cjx9aqn8r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cjx9aqn8r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:earth-5" {...props}></Icon>
