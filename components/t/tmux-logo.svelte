<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qnjfg9fca.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qnjfg9fca"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:tmux-logo" {...props}></Icon>
