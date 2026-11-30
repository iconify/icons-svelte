<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n5bg14ebp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n5bg14ebp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:deepnote-logo" {...props}></Icon>
