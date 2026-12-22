<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sh2-95bel.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sh2-95bel"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:chevron-right" {...props}></Icon>
