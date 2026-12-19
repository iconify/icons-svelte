<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nfzx62vya.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nfzx62vya"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:uikit-input-number-2" {...props}></Icon>
