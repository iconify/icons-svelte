<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/odnh28bql.css';
import '../../css/a/a7qqagb0z.css';
import '../../css/y/yi-chbbav.css';
import '../../css/r/r_v3pmbvg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="odnh28bql"/><path class="a7qqagb0z"/><path class="yi-chbbav"/><path class="r_v3pmbvg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:arrow-left-duotone" {...props}></Icon>
