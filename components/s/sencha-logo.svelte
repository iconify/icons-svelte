<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qngf42byp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qngf42byp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:sencha-logo" {...props}></Icon>
