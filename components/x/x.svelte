<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bilgr2bxw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bilgr2bxw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:x" {...props}></Icon>
