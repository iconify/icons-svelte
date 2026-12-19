<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mnsg5cb3x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mnsg5cb3x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:inbox-plus" {...props}></Icon>
