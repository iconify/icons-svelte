<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/igjvn5bqa.css';
import '../../css/x/xub7-9lrh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="igjvn5bqa"/><path class="xub7-9lrh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:x-com-contrast" {...props}></Icon>
