<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/ts013kbmp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":16,"height":16};
const content = `<path clip-rule="evenodd" class="ts013kbmp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qlementine-icons:lock-filled-16" {...props}></Icon>
