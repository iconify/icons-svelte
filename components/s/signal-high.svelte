<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sv7ay2bxn.css';
import '../../css/v/v0a6yemds.css';
import '../../css/v/vee7cbc1j.css';
import '../../css/s/s1ol7rbix.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="v0a6yemds wm-shadow"/><path class="vee7cbc1j wm-shadow"/><path class="s1ol7rbix"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-brutal:signal-high" {...props}></Icon>
