<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yvep50bzk.css';
import '../../css/q/qn1ltab8e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yvep50bzk"/><path class="qn1ltab8e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:alarm-contrast" {...props}></Icon>
