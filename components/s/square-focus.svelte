<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xtyfvbb7a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xtyfvbb7a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-focus" {...props}></Icon>
