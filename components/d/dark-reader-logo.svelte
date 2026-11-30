<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nkgx9grvr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nkgx9grvr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:dark-reader-logo" {...props}></Icon>
