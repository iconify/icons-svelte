<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nix5ezvtm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nix5ezvtm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:goblet" {...props}></Icon>
