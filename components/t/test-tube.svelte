<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d2v3_wk3b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d2v3_wk3b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:test-tube" {...props}></Icon>
