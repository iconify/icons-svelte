<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/e/egswc9e6q.css';
import '../../css/o/ocd3q5ses.css';
import '../../css/k/k5wwfjjgy.css';
import '../../css/x/xhoh5ub6f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="egswc9e6q"/><path class="ocd3q5ses"/><path class="k5wwfjjgy"/><path class="xhoh5ub6f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:umbrella-filled" {...props}></Icon>
