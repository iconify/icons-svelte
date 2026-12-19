<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dbt1-vb8h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dbt1-vb8h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:path-dot-to-arrow" {...props}></Icon>
