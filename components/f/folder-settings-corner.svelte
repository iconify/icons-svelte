<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nvps6-1cu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nvps6-1cu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-settings-corner" {...props}></Icon>
