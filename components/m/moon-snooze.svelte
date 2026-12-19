<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ac0l16bag.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ac0l16bag"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:moon-snooze" {...props}></Icon>
