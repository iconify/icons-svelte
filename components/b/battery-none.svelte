<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j-im-d9mn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j-im-d9mn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:battery-none" {...props}></Icon>
