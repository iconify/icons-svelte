<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pg3rfl_6r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pg3rfl_6r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:function-play" {...props}></Icon>
