<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ofcmxfb7o.css';
import '../../css/x/x8f2gghbk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="ofcmxfb7o"/><path clip-rule="evenodd" class="x8f2gghbk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:fire-duo-solid" {...props}></Icon>
