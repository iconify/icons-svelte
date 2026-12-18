<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gew-8acxd.css';
import '../../css/d/d2ywa2ivf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gew-8acxd"/><path class="d2ywa2ivf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:multiple-cross-cancel-square-contrast" {...props}></Icon>
