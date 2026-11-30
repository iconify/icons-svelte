<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f-uos4bet.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f-uos4bet"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:base-ui-logo" {...props}></Icon>
