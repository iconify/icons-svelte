<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xzk6tab2y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xzk6tab2y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-double-diagonal-lines" {...props}></Icon>
