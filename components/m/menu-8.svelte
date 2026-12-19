<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nq4cmzban.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nq4cmzban"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:menu-8" {...props}></Icon>
