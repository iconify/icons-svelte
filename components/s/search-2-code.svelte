<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bankflbqk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bankflbqk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:search-2-code" {...props}></Icon>
