<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f__8w9cby.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f__8w9cby"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:box-open-plus" {...props}></Icon>
