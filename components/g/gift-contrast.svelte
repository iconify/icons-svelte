<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y0a497b-u.css';
import '../../css/x/xi1ru2bva.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y0a497b-u"/><path class="xi1ru2bva"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:gift-contrast" {...props}></Icon>
