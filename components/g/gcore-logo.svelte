<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aw3ih3bkc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aw3ih3bkc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:gcore-logo" {...props}></Icon>
