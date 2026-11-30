<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qsd62lbms.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qsd62lbms"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:eslint-logo-filled" {...props}></Icon>
