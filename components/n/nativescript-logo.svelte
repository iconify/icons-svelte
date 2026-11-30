<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o_i5h7pto.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o_i5h7pto"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:nativescript-logo" {...props}></Icon>
