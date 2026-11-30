<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lns__y3gw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lns__y3gw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cross" {...props}></Icon>
