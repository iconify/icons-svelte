<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/o2dydi33t.css';
import '../../css/n/nyeqy1xus.css';
import '../../css/l/llk534lwt.css';
import '../../css/i/ihyblcvqt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="o2dydi33t"/><path class="nyeqy1xus"/><path class="llk534lwt"/><path class="ihyblcvqt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:user-plus" {...props}></Icon>
