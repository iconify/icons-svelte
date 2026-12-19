<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kb92fc1ux.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kb92fc1ux"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:mail-arrow-up" {...props}></Icon>
