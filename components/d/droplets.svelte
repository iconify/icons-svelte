<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/z/zrx81obpe.css';
import '../../css/d/d6tdjh8fq.css';
import '../../css/u/uow2aybks.css';
import '../../css/n/n6reg6jzd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="zrx81obpe"/><path class="d6tdjh8fq"/><path class="uow2aybks"/><path class="n6reg6jzd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:droplets" {...props}></Icon>
