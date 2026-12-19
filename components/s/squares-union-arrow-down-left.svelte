<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ane_wvbhw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ane_wvbhw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:squares-union-arrow-down-left" {...props}></Icon>
