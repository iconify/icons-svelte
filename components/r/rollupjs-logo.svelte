<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/txn67_tai.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="txn67_tai"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:rollupjs-logo" {...props}></Icon>
