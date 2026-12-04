<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/efv08rb7d.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/y5mcnlb9h.css';
import '../../css/l/leqo6kb5z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="efv08rb7d secondary"/><g class="dt0cm9dhy primary"><path class="y5mcnlb9h"/><path class="leqo6kb5z"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:outlet-type-g-duo" {...props}></Icon>
