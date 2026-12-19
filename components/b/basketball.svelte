<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u9u-775-k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u9u-775-k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:basketball" {...props}></Icon>
