<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zezjk5bqx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zezjk5bqx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:search-question" {...props}></Icon>
