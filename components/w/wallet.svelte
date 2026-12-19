<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eozodibot.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eozodibot"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="siunta:wallet" {...props}></Icon>
