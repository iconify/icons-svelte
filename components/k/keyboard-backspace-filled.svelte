<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/twavyi8nq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="twavyi8nq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:keyboard-backspace-filled" {...props}></Icon>
