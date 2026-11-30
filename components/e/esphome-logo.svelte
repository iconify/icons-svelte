<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qwusw9dqt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qwusw9dqt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:esphome-logo" {...props}></Icon>
