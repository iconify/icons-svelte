<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/p37xhb2ss.css';
import '../../css/e/e4ze9brdi.css';
import '../../css/s/sgfw_s7za.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="p37xhb2ss"/><path class="e4ze9brdi"/><path class="sgfw_s7za"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:inbox-minus" {...props}></Icon>
