<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c-k7j36ex.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c-k7j36ex"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:alarm-simple-snooze" {...props}></Icon>
