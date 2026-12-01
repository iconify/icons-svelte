<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kqhqrabwu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kqhqrabwu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:mood-tongue-wink-filled" {...props}></Icon>
