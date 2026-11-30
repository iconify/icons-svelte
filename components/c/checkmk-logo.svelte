<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nhl_0nsub.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nhl_0nsub"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:checkmk-logo" {...props}></Icon>
