<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qdjqwmb-u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qdjqwmb-u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:refresh-2-simple" {...props}></Icon>
