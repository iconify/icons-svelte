<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bdwu7sbxx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bdwu7sbxx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-letter-w" {...props}></Icon>
