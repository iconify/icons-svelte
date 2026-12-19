<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qh11yz0mg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qh11yz0mg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-sheet" {...props}></Icon>
