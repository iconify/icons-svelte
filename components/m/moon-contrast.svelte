<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kxr3l6btr.css';
import '../../css/q/qxnx1pbuj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kxr3l6btr"/><path class="qxnx1pbuj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:moon-contrast" {...props}></Icon>
