<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/iaras6but.css';
import '../../css/m/md98lksaf.css';
import '../../css/a/afhjqfces.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="iaras6but"/><path class="md98lksaf"/><path class="afhjqfces"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:search-favorite" {...props}></Icon>
