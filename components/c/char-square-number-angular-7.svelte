<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n5rsi5bck.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n5rsi5bck"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-square-number-angular-7" {...props}></Icon>
