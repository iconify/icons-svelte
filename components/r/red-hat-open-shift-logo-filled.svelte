<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jpm541wnq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jpm541wnq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:red-hat-open-shift-logo-filled" {...props}></Icon>
