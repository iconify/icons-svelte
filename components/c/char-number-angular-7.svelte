<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wo84dubrl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wo84dubrl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-number-angular-7" {...props}></Icon>
