<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e08k15bnw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e08k15bnw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rectangle-keyboard" {...props}></Icon>
