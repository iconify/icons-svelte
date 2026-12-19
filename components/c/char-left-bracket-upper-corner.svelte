<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h8ox8746a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h8ox8746a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-left-bracket-upper-corner" {...props}></Icon>
