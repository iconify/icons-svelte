<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zdc6ffbrw.css';
import '../../css/t/tb6ookb5e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<rect class="zdc6ffbrw"/><path class="tb6ookb5e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:maglane" {...props}></Icon>
