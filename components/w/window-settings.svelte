<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/imnp05bot.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="imnp05bot"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:window-settings" {...props}></Icon>
