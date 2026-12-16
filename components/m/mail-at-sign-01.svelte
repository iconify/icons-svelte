<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/q/qor5rjb4q.css';
import '../../css/w/wq7nj-bvz.css';
import '../../css/g/gz51hshvx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="qor5rjb4q"/><path class="wq7nj-bvz"/><path class="gz51hshvx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="hugeicons:mail-at-sign-01" {...props}></Icon>
