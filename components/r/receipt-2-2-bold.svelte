<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/btgptne4g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="btgptne4g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:receipt-2-2-bold" {...props}></Icon>
