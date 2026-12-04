<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uz_weo_mi.css';
import '../../css/g/g77kxxbbp.css';
import '../../css/x/xwe2ldb4p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uz_weo_mi"/><path class="g77kxxbbp"/><path class="xwe2ldb4p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:devin" {...props}></Icon>
