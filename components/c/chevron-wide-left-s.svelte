<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oirem8biw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oirem8biw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chevron-wide-left-s" {...props}></Icon>
