<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gx59jim7v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gx59jim7v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:table-freeze-panes" {...props}></Icon>
