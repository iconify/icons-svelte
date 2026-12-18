<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q89nd3b_y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q89nd3b_y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:upload-bar-up" {...props}></Icon>
