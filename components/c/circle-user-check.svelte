<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lhz_1rjhn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lhz_1rjhn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-user-check" {...props}></Icon>
