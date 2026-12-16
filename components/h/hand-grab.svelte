<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zue28wj4a.css';
import '../../css/i/i6402_bbv.css';
import '../../css/i/i62jmbccv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wm-k zue28wj4a"/><path class="i6402_bbv wm-k"/><path class="i62jmbccv wm-k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-bauhaus:hand-grab" {...props}></Icon>
