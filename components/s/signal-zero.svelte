<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g9mp-8blo.css';
import '../../css/s/s86otnp9a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g9mp-8blo wm-shadow"/><path class="s86otnp9a wm-k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-pastel:signal-zero" {...props}></Icon>
