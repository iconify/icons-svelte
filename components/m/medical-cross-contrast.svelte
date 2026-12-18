<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yu6yf050v.css';
import '../../css/g/gvng5y68v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yu6yf050v"/><path class="gvng5y68v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:medical-cross-contrast" {...props}></Icon>
