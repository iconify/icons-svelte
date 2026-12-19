<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t1queqbwu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t1queqbwu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:dresser-mirror" {...props}></Icon>
