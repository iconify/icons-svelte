<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q-drw6bqr.css';
import '../../css/r/rv9qkrbql.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q-drw6bqr"/><path class="rv9qkrbql"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:vibrate-off-filled" {...props}></Icon>
