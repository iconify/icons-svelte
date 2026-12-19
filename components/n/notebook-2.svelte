<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jf4zw8t1d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jf4zw8t1d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:notebook-2" {...props}></Icon>
