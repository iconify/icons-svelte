<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e77uc_5el.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e77uc_5el"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-funnel" {...props}></Icon>
