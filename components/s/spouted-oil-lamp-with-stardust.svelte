<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zmumhkj8v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="zmumhkj8v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:spouted-oil-lamp-with-stardust" {...props}></Icon>
