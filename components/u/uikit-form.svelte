<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b5axc8bsn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b5axc8bsn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:uikit-form" {...props}></Icon>
